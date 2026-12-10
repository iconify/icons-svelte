<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j8np3-nsw.css';
import '../../css/b/byave2bcs.css';
import '../../css/m/mj3ia-aiz.css';
import '../../css/y/yvnjre16a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":60,"height":60};
const content = `<path class="j8np3-nsw"/><path class="byave2bcs"/><path class="mj3ia-aiz"/><path class="yvnjre16a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:pa11y" {...props}></Icon>
