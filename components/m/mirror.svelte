<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xc79hyepk.css';
import '../../css/e/ez__-jb1z.css';
import '../../css/b/bogdjh21k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xc79hyepk"/><path class="ez__-jb1z"/><path class="bogdjh21k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mirror" {...props}></Icon>
