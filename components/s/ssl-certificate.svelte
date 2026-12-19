<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hi9m0bbce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hi9m0bbce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ssl-certificate" {...props}></Icon>
