<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o0326bbai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o0326bbai"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:usdt" {...props}></Icon>
