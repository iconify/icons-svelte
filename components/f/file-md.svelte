<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bge_dbbgy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bge_dbbgy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-md" {...props}></Icon>
