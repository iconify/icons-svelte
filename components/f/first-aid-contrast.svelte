<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h-f1i3fzp.css';
import '../../css/u/uy8i-x-yx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h-f1i3fzp"/><path class="uy8i-x-yx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:first-aid-contrast" {...props}></Icon>
