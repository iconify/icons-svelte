<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q4zj_jbec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q4zj_jbec"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:package-01" {...props}></Icon>
