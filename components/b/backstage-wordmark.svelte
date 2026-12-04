<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv17brgwq.css';
import '../../css/o/o2fjm0buf.css';
import '../../css/t/tgv8p_4dr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="nv17brgwq"/><path class="o2fjm0buf"/><path class="tgv8p_4dr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:backstage-wordmark" {...props}></Icon>
