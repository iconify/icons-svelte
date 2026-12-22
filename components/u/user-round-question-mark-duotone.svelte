<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/v/v7r1inbsi.css';
import '../../css/z/z0jcg8iku.css';
import '../../css/t/tnjwacbck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="v7r1inbsi"/><path class="z0jcg8iku"/><path class="tnjwacbck"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:user-round-question-mark-duotone" {...props}></Icon>
