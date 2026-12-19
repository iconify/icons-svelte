<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/spa5egc8v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="spa5egc8v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:robot-3" {...props}></Icon>
