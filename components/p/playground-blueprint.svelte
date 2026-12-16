<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/e/e938_3bum.css';
import '../../css/z/z1twcfc1j.css';
import '../../css/v/vos5ycisj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="e938_3bum wm-deco"/><path class="wm-deco z1twcfc1j"/><path class="vos5ycisj wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:playground-blueprint" {...props}></Icon>
