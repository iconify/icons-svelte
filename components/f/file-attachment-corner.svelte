<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r64t3mshm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r64t3mshm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-attachment-corner" {...props}></Icon>
