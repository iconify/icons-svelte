<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iz91zozoh.css';
import '../../css/l/lk_bceryr.css';
import '../../css/y/y1qec7b1u.css';
import '../../css/f/fqc6w8b5l.css';
import '../../css/o/o-slvjo4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iz91zozoh"/><path class="lk_bceryr"/><path class="y1qec7b1u"/><path class="fqc6w8b5l"/><path class="o-slvjo4a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:briefcase-plus-duotone" {...props}></Icon>
