<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/ve66kqbsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ve66kqbsk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:wallet-4" {...props}></Icon>
