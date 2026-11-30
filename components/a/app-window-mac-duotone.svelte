<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qkyfnnbsc.css';
import '../../css/d/dzdpzwe4o.css';
import '../../css/h/hidkiybkb.css';
import '../../css/l/lmrrugb2t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qkyfnnbsc"/><path class="qkyfnnbsc"/><path class="dzdpzwe4o"/><path class="hidkiybkb"/><path class="lmrrugb2t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:app-window-mac-duotone" {...props}></Icon>
