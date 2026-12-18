<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kek6g6b-t.css';
import '../../css/q/qr9t9ibcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kek6g6b-t"/><path class="qr9t9ibcd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitch-duo-solid" {...props}></Icon>
