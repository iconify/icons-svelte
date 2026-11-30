<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ltgus9bmx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ltgus9bmx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:greasy-fork-logo-filled" {...props}></Icon>
