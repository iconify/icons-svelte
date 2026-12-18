<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/atkrmdy9c.css';
import '../../css/e/er1moabif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="atkrmdy9c"/><path class="er1moabif"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-out-right-duo-stroke" {...props}></Icon>
