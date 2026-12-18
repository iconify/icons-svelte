<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/fg8h0en6d.css';
import '../../css/m/msnw7b9uc.css';
import '../../css/h/hs6gmbb6o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fg8h0en6d"/><path class="msnw7b9uc"/><path class="hs6gmbb6o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:submarine" {...props}></Icon>
