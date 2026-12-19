<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwm28icot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qwm28icot"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:model-lightweighting-2" {...props}></Icon>
