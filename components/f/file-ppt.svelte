<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sr5r7g5bq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sr5r7g5bq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-ppt" {...props}></Icon>
