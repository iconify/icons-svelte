<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jq9t9vz_d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jq9t9vz_d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder-alert" {...props}></Icon>
