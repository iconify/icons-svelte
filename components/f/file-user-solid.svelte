<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fxtmoeb7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fxtmoeb7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-user-solid" {...props}></Icon>
