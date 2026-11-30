<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cp393v-ms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cp393v-ms"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:infinity" {...props}></Icon>
