<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tnvej4j9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tnvej4j9d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:microsoft" {...props}></Icon>
