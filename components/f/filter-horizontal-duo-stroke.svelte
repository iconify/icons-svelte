<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qmra54bdm.css';
import '../../css/a/az2t6kbyb.css';
import '../../css/s/sees2sg_k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qmra54bdm"/><path class="az2t6kbyb"/><path class="sees2sg_k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-horizontal-duo-stroke" {...props}></Icon>
