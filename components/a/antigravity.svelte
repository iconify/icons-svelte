<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/akny_i7zi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="akny_i7zi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:antigravity" {...props}></Icon>
