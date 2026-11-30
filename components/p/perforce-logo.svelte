<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kfvanhblj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kfvanhblj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:perforce-logo" {...props}></Icon>
