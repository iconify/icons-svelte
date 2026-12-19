<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kr5cu0fqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kr5cu0fqb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tenx-pay-bold" {...props}></Icon>
