<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/octehgb6s.css';
import '../../css/l/lz5bzhbjy.css';
import '../../css/i/izou83f4e.css';
import '../../css/o/ojhb_wbkl.css';
import '../../css/r/rrgabdbqh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="octehgb6s"/><path class="lz5bzhbjy"/><path class="izou83f4e"/><path class="ojhb_wbkl"/><path class="rrgabdbqh"/><path class="lz5bzhbjy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-key-duotone" {...props}></Icon>
