<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rmktywb5f.css';
import '../../css/k/kt63hcb8u.css';
import '../../css/f/fad3hp6nu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rmktywb5f"/><path class="kt63hcb8u"/><path class="fad3hp6nu"/><path class="rmktywb5f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shopping-bag-duotone" {...props}></Icon>
