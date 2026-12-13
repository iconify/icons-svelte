<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lckx61z2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lckx61z2g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:google-play" {...props}></Icon>
