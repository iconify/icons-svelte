<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qy3347bho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qy3347bho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:restart" {...props}></Icon>
