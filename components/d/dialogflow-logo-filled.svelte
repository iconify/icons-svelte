<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n22x1p3ga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n22x1p3ga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dialogflow-logo-filled" {...props}></Icon>
