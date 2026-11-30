<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/lm4legbua.css';
import '../../css/b/b3gj9mbdr.css';
import '../../css/r/r6083bbqm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lm4legbua"/><path class="b3gj9mbdr"/><path class="r6083bbqm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:elevator-duotone" {...props}></Icon>
