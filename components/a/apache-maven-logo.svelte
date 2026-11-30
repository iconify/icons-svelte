<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jko1lbovz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jko1lbovz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-maven-logo" {...props}></Icon>
