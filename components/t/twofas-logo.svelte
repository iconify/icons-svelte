<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gdeo_vbqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gdeo_vbqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:twofas-logo" {...props}></Icon>
