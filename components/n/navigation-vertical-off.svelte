<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fx2_941br.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fx2_941br"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:navigation-vertical-off" {...props}></Icon>
