<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t94u3balv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t94u3balv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:turn-down-right" {...props}></Icon>
