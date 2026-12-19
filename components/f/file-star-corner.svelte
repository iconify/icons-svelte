<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n2ncc6bjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n2ncc6bjp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-star-corner" {...props}></Icon>
