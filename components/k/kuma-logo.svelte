<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vqoi4pbcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vqoi4pbcw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kuma-logo" {...props}></Icon>
