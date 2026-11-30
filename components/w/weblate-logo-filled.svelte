<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tp_j6erhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tp_j6erhb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:weblate-logo-filled" {...props}></Icon>
