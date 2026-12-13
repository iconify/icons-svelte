<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ma-xjbbmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ma-xjbbmu primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:sketch-app-duotone" {...props}></Icon>
