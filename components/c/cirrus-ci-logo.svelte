<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pl4byvbpz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pl4byvbpz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cirrus-ci-logo" {...props}></Icon>
