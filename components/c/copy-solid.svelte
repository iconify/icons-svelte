<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uhv57sbhe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uhv57sbhe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:copy-solid" {...props}></Icon>
