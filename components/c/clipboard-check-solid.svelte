<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bces06anm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="bces06anm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clipboard-check-solid" {...props}></Icon>
