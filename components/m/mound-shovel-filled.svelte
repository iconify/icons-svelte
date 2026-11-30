<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gmenpsbha.css';
import '../../css/e/ed8uleb5p.css';
import '../../css/x/xgh851mrn.css';
import '../../css/r/ruskcibkl.css';
import '../../css/n/n15nkyt7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gmenpsbha"/><path class="ed8uleb5p"/><path class="xgh851mrn"/><path class="ruskcibkl"/><path class="n15nkyt7c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mound-shovel-filled" {...props}></Icon>
