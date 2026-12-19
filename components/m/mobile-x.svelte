<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rb1iqpbcl.css';
import '../../css/d/djsrlxbpe.css';
import '../../css/f/flrqndb9r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rb1iqpbcl"/><path class="djsrlxbpe"/><path class="flrqndb9r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:mobile-x" {...props}></Icon>
