<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/u/uc80d2qcm.css';
import '../../css/p/p-ws8_1ts.css';
import '../../css/b/byw5_3baq.css';
import '../../css/e/emoy9fbht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="uc80d2qcm"/><path class="p-ws8_1ts"/><path class="byw5_3baq"/><path class="emoy9fbht"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:clipboard-copy-duotone" {...props}></Icon>
