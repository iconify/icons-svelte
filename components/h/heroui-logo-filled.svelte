<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c--tb7b-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c--tb7b-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:heroui-logo-filled" {...props}></Icon>
