<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eln4as0er.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eln4as0er"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:coins" {...props}></Icon>
