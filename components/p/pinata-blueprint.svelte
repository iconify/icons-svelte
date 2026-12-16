<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/f/f-yj0cbie.css';
import '../../css/c/c6to3bbvy.css';
import '../../css/q/qf7fgeb5k.css';
import '../../css/u/uod_dlbaw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="f-yj0cbie wm-deco"/><path class="c6to3bbvy wm-deco"/><path class="qf7fgeb5k wm-a"/><path class="uod_dlbaw wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:pinata-blueprint" {...props}></Icon>
