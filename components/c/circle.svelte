<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q6y_vcbud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q6y_vcbud"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:circle" {...props}></Icon>
