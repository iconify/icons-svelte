<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wen8s17rv.css';
import '../../css/c/c8hqwzbal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wen8s17rv"/><path class="c8hqwzbal"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:first-aid-duo-stroke" {...props}></Icon>
