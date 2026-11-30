<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vv-9tjurc.css';
import '../../css/b/bgf5kmbmm.css';
import '../../css/p/p_dzlwb1b.css';
import '../../css/a/a2vz9wcor.css';
import '../../css/t/t3502gnas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vv-9tjurc"/><path class="vv-9tjurc"/><path class="bgf5kmbmm"/><path class="p_dzlwb1b"/><path class="a2vz9wcor"/><path class="t3502gnas"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ruler-duotone" {...props}></Icon>
