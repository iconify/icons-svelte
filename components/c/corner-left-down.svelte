<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/un5vjobsb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="un5vjobsb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-left-down" {...props}></Icon>
