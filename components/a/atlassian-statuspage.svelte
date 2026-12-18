<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/es-mvugez.css';
import '../../css/c/c_rwv6oiv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="es-mvugez"/><path class="c_rwv6oiv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:atlassian-statuspage" {...props}></Icon>
