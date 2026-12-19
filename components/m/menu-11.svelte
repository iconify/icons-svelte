<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kjr9p2bqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kjr9p2bqe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-11" {...props}></Icon>
