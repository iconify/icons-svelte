<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pt72d5bhm.css';
import '../../css/t/tt9f763no.css';
import '../../css/m/mqjl2cofm.css';
import '../../css/s/s_qnepbtm.css';
import '../../css/j/j3ato-bxi.css';
import '../../css/d/ds_qvubnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pt72d5bhm"/><path class="tt9f763no"/><path class="mqjl2cofm"/><path class="s_qnepbtm"/><path class="j3ato-bxi"/><path class="ds_qvubnl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kanban-duotone" {...props}></Icon>
