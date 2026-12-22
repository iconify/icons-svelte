<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/upd__1ber.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="upd__1ber"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:crio" {...props}></Icon>
