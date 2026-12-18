<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fo66atvvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fo66atvvz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:audio-description" {...props}></Icon>
