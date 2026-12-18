<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/flxtim63d.css';
import '../../css/x/xsvlo5liw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="flxtim63d"/><path class="xsvlo5liw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:photo-image-plus-solid" {...props}></Icon>
