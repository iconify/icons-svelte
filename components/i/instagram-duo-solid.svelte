<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rr62cmhnm.css';
import '../../css/q/q1t387b8a.css';
import '../../css/o/o-rztwbcn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rr62cmhnm"/><path class="q1t387b8a"/><path class="o-rztwbcn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:instagram-duo-solid" {...props}></Icon>
