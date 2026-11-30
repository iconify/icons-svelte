<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/empxf0ahv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="empxf0ahv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zx-logo-filled" {...props}></Icon>
