<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/v/v3y_pjwzg.css';
import '../../css/x/xurpiib7h.css';
import '../../css/k/kn5pvxjgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="v3y_pjwzg wm-deco"/><path class="wm-deco xurpiib7h"/><path class="kn5pvxjgd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:abacus-blueprint" {...props}></Icon>
