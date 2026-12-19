<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmgtktkod.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mmgtktkod"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-lightning" {...props}></Icon>
