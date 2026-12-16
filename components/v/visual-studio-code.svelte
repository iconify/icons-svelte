<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xc62nub8y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xc62nub8y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:visual-studio-code" {...props}></Icon>
