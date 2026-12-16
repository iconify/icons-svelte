<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fuasgnbsd.css';
import '../../css/f/fz_wf0w-c.css';
import '../../css/x/xfekdgbnn.css';
import '../../css/k/k63z6gbxm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fuasgnbsd wm-k"/><circle class="fz_wf0w-c"/><circle class="xfekdgbnn"/><path class="k63z6gbxm wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:octopus" {...props}></Icon>
