<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v49qhmi1f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v49qhmi1f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:streamlit-logo" {...props}></Icon>
