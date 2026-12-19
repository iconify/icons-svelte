<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v-bmlktdn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v-bmlktdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-3-text" {...props}></Icon>
