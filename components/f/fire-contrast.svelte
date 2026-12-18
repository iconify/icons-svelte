<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5f5uxb3v.css';
import '../../css/q/q6usuib9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="c5f5uxb3v"/><path class="q6usuib9f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:fire-contrast" {...props}></Icon>
