<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qmy4bmb0h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qmy4bmb0h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:shield-minus" {...props}></Icon>
