<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om1zzchev.css';
import '../../css/s/s9rpxkbeo.css';
import '../../css/x/xmk6d0tfd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="om1zzchev"/><path class="s9rpxkbeo"/><path class="xmk6d0tfd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-love-heart-duo-stroke" {...props}></Icon>
