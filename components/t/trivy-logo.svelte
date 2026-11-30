<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q5imiqmyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q5imiqmyi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:trivy-logo" {...props}></Icon>
