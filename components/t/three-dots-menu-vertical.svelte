<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/alzbrsa8t.css';
import '../../css/i/iw-h9ix6j.css';
import '../../css/g/gck22xi3r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="alzbrsa8t"/><path class="iw-h9ix6j"/><path class="gck22xi3r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:three-dots-menu-vertical" {...props}></Icon>
