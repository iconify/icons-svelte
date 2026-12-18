<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/atkrmdy9c.css';
import '../../css/g/gh8bk1b1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="atkrmdy9c"/><path class="gh8bk1b1k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-in-right-duo-stroke" {...props}></Icon>
