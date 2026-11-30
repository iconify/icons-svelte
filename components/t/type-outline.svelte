<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tjp53-bvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tjp53-bvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:type-outline" {...props}></Icon>
