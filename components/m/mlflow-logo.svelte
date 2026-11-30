<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fo8ss5bui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fo8ss5bui"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mlflow-logo" {...props}></Icon>
