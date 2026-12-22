<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pm73iyntv.css';
import '../../css/c/c0_hr894q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pm73iyntv"/><path class="c0_hr894q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:person-cycling-filled" {...props}></Icon>
