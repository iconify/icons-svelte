<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/q/q8yme8c2w.css';
import '../../css/g/gcd5-qxvl.css';
import '../../css/t/tkto-6bxc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="q8yme8c2w"/><path class="gcd5-qxvl"/><path class="tkto-6bxc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:shapes" {...props}></Icon>
