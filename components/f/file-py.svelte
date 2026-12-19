<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oovjf2ipm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oovjf2ipm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-py" {...props}></Icon>
