<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/to48lgbkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="to48lgbkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lm-studio-logo" {...props}></Icon>
