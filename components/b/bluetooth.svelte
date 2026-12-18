<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/liqo53nek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="liqo53nek"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bluetooth" {...props}></Icon>
