<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hwl5a-bsr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hwl5a-bsr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-down-a-z" {...props}></Icon>
