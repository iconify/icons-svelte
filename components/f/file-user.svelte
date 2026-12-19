<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pob30gbxo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pob30gbxo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-user" {...props}></Icon>
