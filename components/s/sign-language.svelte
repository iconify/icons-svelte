<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vz0c2bbwe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vz0c2bbwe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sign-language" {...props}></Icon>
