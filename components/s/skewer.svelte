<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nvab52wos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nvab52wos"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:skewer" {...props}></Icon>
