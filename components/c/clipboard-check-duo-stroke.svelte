<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdrem4yrp.css';
import '../../css/k/ktnic3b7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdrem4yrp"/><path class="ktnic3b7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clipboard-check-duo-stroke" {...props}></Icon>
