<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jwt97bbgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jwt97bbgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:egg-crack" {...props}></Icon>
