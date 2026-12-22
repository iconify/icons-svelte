<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eq8adsg0j.css';
import '../../css/z/zw8sw33xh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eq8adsg0j"/><path clip-rule="evenodd" class="zw8sw33xh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:drama-filled" {...props}></Icon>
