<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lw0485bea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lw0485bea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:radar" {...props}></Icon>
