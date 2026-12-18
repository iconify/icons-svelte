<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ayyi8ocjm.css';
import '../../css/f/fh5mj4u8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ayyi8ocjm"/><path class="fh5mj4u8q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-out-right-solid" {...props}></Icon>
