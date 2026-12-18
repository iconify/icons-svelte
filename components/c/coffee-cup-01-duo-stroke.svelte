<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aq3fixbww.css';
import '../../css/k/ky7hjb8wt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aq3fixbww"/><path class="ky7hjb8wt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:coffee-cup-01-duo-stroke" {...props}></Icon>
