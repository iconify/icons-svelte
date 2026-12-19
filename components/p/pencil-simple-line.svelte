<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gaknwflog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gaknwflog"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pencil-simple-line" {...props}></Icon>
