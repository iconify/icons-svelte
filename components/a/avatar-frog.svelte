<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o96e-ac1p.css';
import '../../css/e/ecx36p-4m.css';
import '../../css/u/ul4lp4b0p.css';
import '../../css/g/ggybaebrw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o96e-ac1p wm-k"/><path class="ecx36p-4m wm-k"/><path class="ul4lp4b0p wm-k"/><path class="ggybaebrw wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:avatar-frog" {...props}></Icon>
