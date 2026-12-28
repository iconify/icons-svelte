<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u23j1ciae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u23j1ciae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:hammer-ball-peen" {...props}></Icon>
