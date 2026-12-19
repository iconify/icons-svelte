<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h2bh-11_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h2bh-11_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-merge-down-round" {...props}></Icon>
