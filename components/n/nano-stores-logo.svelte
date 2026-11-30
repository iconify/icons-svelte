<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mats-ttoj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mats-ttoj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nano-stores-logo" {...props}></Icon>
