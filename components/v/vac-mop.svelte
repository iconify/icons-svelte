<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uh4sp52al.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uh4sp52al"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:vac-mop" {...props}></Icon>
