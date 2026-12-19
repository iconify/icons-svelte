<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u3b1xccpd.css';
import '../../css/w/wm7i4wbqb.css';
import '../../css/a/a9bi9nfbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u3b1xccpd"/><path class="wm7i4wbqb"/><path class="a9bi9nfbc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:settings-twotone" {...props}></Icon>
