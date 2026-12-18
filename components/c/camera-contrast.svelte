<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xcc4fpbpw.css';
import '../../css/u/uzjskcbad.css';
import '../../css/d/didmv4rqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xcc4fpbpw"/><path class="uzjskcbad"/><path class="didmv4rqr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:camera-contrast" {...props}></Icon>
