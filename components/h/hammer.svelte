<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a34n0mbef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a34n0mbef"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hammer" {...props}></Icon>
