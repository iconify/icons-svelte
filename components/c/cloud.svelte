<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mjv8fkbyk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mjv8fkbyk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:cloud" {...props}></Icon>
