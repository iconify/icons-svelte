<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v1fvvgbin.css';
import '../../css/c/c66uysbwe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v1fvvgbin"/><path class="c66uysbwe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield-check-duo-stroke" {...props}></Icon>
