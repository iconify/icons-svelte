<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h5g96ykor.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h5g96ykor"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dialogflow-logo" {...props}></Icon>
